import { useState } from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";

export default function RifasPage() {
  const generarNumeros = () =>
    Array.from({ length: 100 }, (_, i) => ({
      numero: i.toString().padStart(2, "0"),
      disponible: true,
    }));

  const toLocalDatetime = (iso) => {
    if (!iso) return "";
    const d = new Date(iso);
    const pad = (n) => n.toString().padStart(2, "0");
    return `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}T${pad(
      d.getHours()
    )}:${pad(d.getMinutes())}`;
  };
  const isoFromLocal = (local) => {
    if (!local) return null;
    return new Date(local).toISOString();
  };

  const [rifa, setRifa] = useState({
    id: 1,
    titulo: "Rifa iPhone 15 Pro",
    descripcion: "Participa para ganar un iPhone 15 Pro nuevo en caja.",
    premio: "iPhone 15 Pro",
    acumulado: "$0",
    nombreGanador: "",
    fechaHora: new Date().toISOString(),
    numeros: generarNumeros(),
    ganador: null,
  });

  const [adminMode, setAdminMode] = useState(false);
  const [password, setPassword] = useState("");
  const [newRifa, setNewRifa] = useState({
    titulo: "",
    descripcion: "",
    premio: "",
    acumulado: "",
    fechaHora: toLocalDatetime(new Date().toISOString()),
  });
  const [editing, setEditing] = useState(false);
  const [editValues, setEditValues] = useState({
    titulo: "",
    descripcion: "",
    premio: "",
    acumulado: "",
    nombreGanador: "",
    fechaHora: "",
  });

  const handleAddRifa = () => {
    setRifa({
      id: 1,
      titulo: newRifa.titulo,
      descripcion: newRifa.descripcion,
      premio: newRifa.premio,
      acumulado: newRifa.acumulado,
      nombreGanador: "",
      fechaHora: isoFromLocal(newRifa.fechaHora),
      numeros: generarNumeros(),
      ganador: null,
    });
    setNewRifa({
      titulo: "",
      descripcion: "",
      premio: "",
      acumulado: "",
      fechaHora: toLocalDatetime(new Date().toISOString()),
    });
  };

  const handleUpdateRifa = () => {
    setRifa({
      ...rifa,
      titulo: editValues.titulo,
      descripcion: editValues.descripcion,
      premio: editValues.premio,
      acumulado: editValues.acumulado,
      nombreGanador: editValues.nombreGanador,
      fechaHora: isoFromLocal(editValues.fechaHora) || rifa.fechaHora,
    });
    setEditing(false);
  };

  const eliminarRifa = () => {
    setRifa(null);
  };

  const asignarGanador = (numero) => {
    setRifa({
      ...rifa,
      ganador: numero.toString().padStart(2, "0"),
    });
  };

  const toggleDisponibilidad = (numero) => {
    setRifa({
      ...rifa,
      numeros: rifa.numeros.map((n) =>
        n.numero === numero ? { ...n, disponible: !n.disponible } : n
      ),
    });
  };

  return (
    <div className="p-6 max-w-6xl mx-auto">
      <h1 className="text-3xl font-bold text-center mb-6">🎟️ FDS Super STAR - Rifas Online</h1>

      {!adminMode && (
        <div className="max-w-sm mx-auto mb-6">
          <Input
            type="password"
            placeholder="Contraseña admin"
            value={password}
            onChange={(e) => setPassword(e.target.value)}
            className="mb-2"
          />
          <Button
            className="w-full"
            onClick={() => password === "fds123" && setAdminMode(true)}
          >
            Entrar como Admin
          </Button>
        </div>
      )}

      {adminMode && !rifa && (
        <div className="bg-gray-100 p-4 rounded-xl shadow-md mb-6">
          <h2 className="text-xl font-bold mb-4">Subir nueva rifa</h2>
          <div className="grid md:grid-cols-2 gap-4 mb-4">
            <Input
              placeholder="Título de la rifa"
              value={newRifa.titulo}
              onChange={(e) => setNewRifa({ ...newRifa, titulo: e.target.value })}
            />
            <Input
              placeholder="Descripción"
              value={newRifa.descripcion}
              onChange={(e) =>
                setNewRifa({ ...newRifa, descripcion: e.target.value })
              }
            />
            <Input
              placeholder="Premio"
              value={newRifa.premio}
              onChange={(e) => setNewRifa({ ...newRifa, premio: e.target.value })}
            />
            <Input
              placeholder="Acumulado"
              value={newRifa.acumulado}
              onChange={(e) => setNewRifa({ ...newRifa, acumulado: e.target.value })}
            />
            <Input
              type="datetime-local"
              value={newRifa.fechaHora}
              onChange={(e) => setNewRifa({ ...newRifa, fechaHora: e.target.value })}
            />
          </div>
          <Button onClick={handleAddRifa}>Agregar nueva rifa</Button>
        </div>
      )}

      {rifa && (
        <Card className="shadow-lg rounded-2xl">
          <CardContent className="p-4">
            {editing ? (
              <div className="mb-4">
                <Input
                  className="mb-2"
                  value={editValues.titulo}
                  onChange={(e) =>
                    setEditValues({ ...editValues, titulo: e.target.value })
                  }
                />
                <Input
                  className="mb-2"
                  value={editValues.descripcion}
                  onChange={(e) =>
                    setEditValues({ ...editValues, descripcion: e.target.value })
                  }
                />
                <Input
                  className="mb-2"
                  value={editValues.premio}
                  onChange={(e) =>
                    setEditValues({ ...editValues, premio: e.target.value })
                  }
                />
                <Input
                  className="mb-2"
                  value={editValues.acumulado}
                  onChange={(e) =>
                    setEditValues({ ...editValues, acumulado: e.target.value })
                  }
                />
                <Input
                  className="mb-2"
                  placeholder="Nombre del ganador"
                  value={editValues.nombreGanador}
                  onChange={(e) =>
                    setEditValues({ ...editValues, nombreGanador: e.target.value })
                  }
                />
                <Input
                  type="datetime-local"
                  className="mb-2"
                  value={editValues.fechaHora}
                  onChange={(e) =>
                    setEditValues({ ...editValues, fechaHora: e.target.value })
                  }
                />
                <Button onClick={handleUpdateRifa}>Guardar</Button>
              </div>
            ) : (
              <>
                <h2 className="text-xl font-semibold mb-2">{rifa.titulo}</h2>
                <p className="text-gray-600 mb-2">{rifa.descripcion}</p>
                <p className="text-gray-800 font-medium mb-2">🎁 Premio: {rifa.premio}</p>
                <p className="text-gray-800 font-medium mb-2">💰 Acumulado: {rifa.acumulado}</p>
                {rifa.nombreGanador && (
                  <p className="text-blue-600 font-semibold mb-2">👤 Ganador: {rifa.nombreGanador}</p>
                )}
                <p className="text-sm text-gray-600 mb-2">
                  📅 Fecha y hora: {rifa.fechaHora ? new Date(rifa.fechaHora).toLocaleString("es-CO", { year: "numeric", month: "short", day: "2-digit", hour: "2-digit", minute: "2-digit" }) : "Sin fecha"}
                </p>
                {adminMode && (
                  <div className="flex gap-2 mb-4">
                    <Button
                      onClick={() => {
                        setEditing(true);
                        setEditValues({
                          titulo: rifa.titulo,
                          descripcion: rifa.descripcion,
                          premio: rifa.premio,
                          acumulado: rifa.acumulado,
                          nombreGanador: rifa.nombreGanador || "",
                          fechaHora: toLocalDatetime(rifa.fechaHora) || toLocalDatetime(new Date().toISOString()),
                        });
                      }}
                    >
                      Editar rifa
                    </Button>
                    <Button onClick={eliminarRifa} variant="destructive">
                      Eliminar rifa
                    </Button>
                  </div>
                )}
              </>
            )}

            <h3 className="font-semibold mb-2">Números disponibles:</h3>
            <div className="grid grid-cols-10 gap-2 mb-4">
              {rifa.numeros.map((n) => (
                <Button
                  key={n.numero}
                  variant={n.disponible ? "default" : "secondary"}
                  disabled={!n.disponible && !adminMode}
                  onClick={() => adminMode && toggleDisponibilidad(n.numero)}
                  className={`w-full ${!n.disponible && "line-through"}`}
                >
                  {n.numero}
                </Button>
              ))}
            </div>

            {rifa.ganador ? (
              <p className="text-green-600 font-bold">
                🏆 Número ganador: {rifa.ganador}
              </p>
            ) : (
              <p className="text-yellow-600 font-semibold mb-2">
                ⏳ En progreso - aún sin ganador
              </p>
            )}

            {adminMode && !rifa.ganador && (
              <div className="flex gap-2 mt-2">
                <Input
                  id="ganador-input"
                  type="number"
                  placeholder="Número ganador (00-99)"
                  onKeyDown={(e) => {
                    if (e.key === "Enter") asignarGanador(Number(e.target.value));
                  }}
                />
                <Button
                  onClick={() => {
                    const input = document.querySelector("#ganador-input");
                    if (input) asignarGanador(Number(input.value));
                  }}
                >
                  Asignar
                </Button>
              </div>
            )}
          </CardContent>
        </Card>
      )}
    </div>
  );
}
